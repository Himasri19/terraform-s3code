provider "aws" {
  region = "us-east-1"
}
variable "bucket_names" {
  default = ["dev-bucket", "test-bucket", "prod-bucket"]
}
resource "aws_s3_bucket" "buckets" {
  for_each = toset(var.bucket_names)

  bucket = "${each.value}-${random_id.suffix.hex}"
}
resource "random_id" "suffix" {
  byte_length = 4
}
