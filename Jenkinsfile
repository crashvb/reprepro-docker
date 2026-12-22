pipeline {
	agent {
		label "docker"
	}
	environment {
		DOCKER_IMAGE_NAME = "crashvb/reprepro"
		DOCKER_TAG = "latest"
		OCI_LAYOUT = "image-${env.BUILD_ID}"
		tag_commit = sh(
			script: "git rev-parse --short=12 --verify HEAD",
			returnStdout: true
		).trim()
		tag_date = sh(
			script: "date '+%Y%m%d%H%M'",
			returnStdout: true
		).trim()
	}
	options {
		disableConcurrentBuilds()
	}
	stages {
		stage("build") {
			steps {
				script {
					dockerfile = ("${env.DOCKER_TAG}" != "latest") ? "${env.DOCKER_TAG}/" : "."
					def builder = sh(script: "docker buildx create --driver docker-container", returnStdout: true).trim()
					try {
						sh """
							docker buildx build \
								--builder "${builder}" \
								--platform linux/amd64,linux/arm64 \
								--tag "${env.DOCKER_IMAGE_NAME}:${env.DOCKER_TAG}" \
								--build-arg "org_opencontainers_image_created=${env.tag_date}" \
								--build-arg "org_opencontainers_image_revision=${env.tag_commit}" \
								--no-cache \
								--pull \
								--output "type=oci,dest=${env.WORKSPACE}/${env.OCI_LAYOUT},tar=false" \
								"${dockerfile}"
						"""
					} finally {
						sh "docker buildx rm '${builder}'"
					}
				}
			}
		}
		stage("deploy") {
			steps {
				script {
					if (!env.DOCKER_REGISTRY_PRIVATE?.trim() || !env.DOCKER_REGISTRY_PUBLIC?.trim()) {
						error("Configure DOCKER_REGISTRY_PRIVATE and DOCKER_REGISTRY_PUBLIC in Jenkins.")
					}
					tag_prefix = ("${env.DOCKER_TAG}" != "latest") ? "${env.DOCKER_TAG}-" : ""
					def publish = {
						def image = docker.image(env.DOCKER_IMAGE_NAME).imageName()
						sh """
							docker buildx imagetools create \
								--tag "${image}:${tag_prefix}${tag_commit}" \
								--tag "${image}:${tag_prefix}${tag_date}" \
								--tag "${image}:${env.DOCKER_TAG}" \
								"oci-layout://${env.WORKSPACE}/${env.OCI_LAYOUT}:${env.DOCKER_TAG}"
						"""
						def manifest = sh(script: "docker buildx imagetools inspect '${image}:${env.DOCKER_TAG}'", returnStdout: true)
						if (!manifest.contains("linux/amd64") || !manifest.contains("linux/arm64")) {
							error("Missing AMD64 or ARM64 manifest for ${image}:${env.DOCKER_TAG}")
						}
					}
					docker.withRegistry(env.DOCKER_REGISTRY_PRIVATE, "docker-registry-token") {
						publish()
					}
					docker.withRegistry(env.DOCKER_REGISTRY_PUBLIC, "dockerhub-token") {
						publish()
					}
				}
			}
		}
	}
	post {
		always {
			dir(env.OCI_LAYOUT) {
				deleteDir()
			}
		}
	}
}
