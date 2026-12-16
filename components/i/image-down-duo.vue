<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/szji8qbsj.css';
import '../../css/b/bx26uc31a.css';
import '../../css/g/gh-xu6u1e.css';
import '../../css/s/sy7kpcbuo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="szji8qbsj"/><path class="bx26uc31a wm-s"/><path class="gh-xu6u1e"/><path class="sy7kpcbuo wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:image-down-duo" /></template>
