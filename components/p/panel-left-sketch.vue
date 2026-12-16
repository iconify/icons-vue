<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/k_-aedc4h.css';
import '../../css/f/fq170ub6j.css';
import '../../css/b/b8ayovb8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="k_-aedc4h"/><path class="fq170ub6j wm-k"/><path class="b8ayovb8q wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:panel-left-sketch" /></template>
