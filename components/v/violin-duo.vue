<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ioufxnypm.css';
import '../../css/j/jwn34sbzx.css';
import '../../css/h/hkcj5-bst.css';
import '../../css/t/tw63fvbkj.css';
import '../../css/s/srzbuubgt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ioufxnypm"/><path class="jwn34sbzx wm-a"/><path class="hkcj5-bst wm-a"/><path class="tw63fvbkj"/><path class="srzbuubgt wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:violin-duo" /></template>
