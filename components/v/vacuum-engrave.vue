<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/w5cor1b9v.css';
import '../../css/s/ss26grbmn.css';
import '../../css/y/y53klhbdo.css';
import '../../css/n/najzf1b2f.css';
import '../../css/l/lww2n5w9y.css';
import '../../css/b/bryi61b9i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="w5cor1b9v wm-k"/><path class="ss26grbmn wm-a"/><path class="wm-shadow y53klhbdo"/><path class="najzf1b2f wm-a"/><path class="lww2n5w9y wm-k"/><circle class="bryi61b9i wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:vacuum-engrave" /></template>
