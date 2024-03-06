# To run ssh tests invoke as: env SAVANNAH_USER=$USER make check
# This allows a clean checkout and run to succeed by skipping ssh tests.

TESTS = \
  bzr-bzr bzr-rsync bzr-ssh bzr-web \
  cvs-pserver cvs-rsync cvs-ssh cvs-web \
  git-git git-http git-https git-rsync git-ssh git-web \
  hg-hg hg-rsync hg-ssh hg-web \
  svn-http svn-https svn-rsync svn-ssh svn-svn svn-web \
  download-rsync download-mirror-web download-web \
  download-download download-upload \
  audio-video-web audio-video-rsync audio-video-ssh \
  cert-check planet-news-list \
  mgt-web other-web \
  tla-web

EXTRA_DIST = $(TESTS)

XFAIL_TESTS = other-web
