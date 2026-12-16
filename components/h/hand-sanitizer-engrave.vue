<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/rzxi50-pr.css';
import '../../css/f/fbwnhlb4x.css';
import '../../css/k/kj9zbubgh.css';
import '../../css/d/dsw0gkb3y.css';
import '../../css/u/uaudrsbah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="rzxi50-pr wm-k"/><path class="fbwnhlb4x wm-a"/><path class="kj9zbubgh wm-shadow"/><path class="dsw0gkb3y wm-k"/><path class="uaudrsbah wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-sanitizer-engrave" /></template>
