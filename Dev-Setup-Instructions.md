1  Instructions for install on EC2 instance (a bit dated, hacky): https://gist.github.com/erikbern/78ba519b97b440e10640

2  AMI with TensorFlow: https://aws.amazon.com/marketplace/pp/B01AOE205O

3  Update packages:
- `sudo yum update`
- `sudo yum upgrade`

4  Set up a secure Jupyter notebook server: http://jupyter-notebook.readthedocs.org/en/latest/public_server.html

5  Matplotlib:
- `sudo yum install freetype-devel libpng-devel`
- `sudo pip install matplotlib`