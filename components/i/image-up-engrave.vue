<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/vcf5mxbrt.css';
import '../../css/d/d34e-148w.css';
import '../../css/s/seectvbdv.css';
import '../../css/g/gh-xu6u1e.css';
import '../../css/s/sy7kpcbuo.css';
import '../../css/f/fkk03z1eo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="vcf5mxbrt wm-k"/><path class="d34e-148w wm-s"/><path class="seectvbdv wm-shadow"/><path class="gh-xu6u1e wm-k"/><path class="sy7kpcbuo wm-a"/><path class="fkk03z1eo wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:image-up-engrave" /></template>
