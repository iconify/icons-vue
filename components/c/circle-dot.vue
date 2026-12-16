<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l5eak3k2p.css';
import '../../css/l/l37ypubmk.css';
import '../../css/t/texfe7b7y.css';
import '../../css/i/iyflfubem.css';
import '../../css/c/c82ml2b_x.css';
import '../../css/p/pxqahlbbz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="l5eak3k2p"><circle class="l37ypubmk wm-shadow"/><circle class="texfe7b7y wm-shadow"/><circle class="iyflfubem wm-shadow"/><circle class="c82ml2b_x wm-k"/><circle class="pxqahlbbz wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:circle-dot" /></template>
