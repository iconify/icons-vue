<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b-puowbze.css';
import '../../css/g/gxsbi2bur.css';
import '../../css/f/f_2bde1jq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b-puowbze wm-k"/><path class="gxsbi2bur wm-k"/><path class="f_2bde1jq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:sleigh" /></template>
