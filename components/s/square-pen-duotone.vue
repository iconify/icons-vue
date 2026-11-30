<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v0o4mebnt.css';
import '../../css/y/yvx90tbmf.css';
import '../../css/p/pgrmf7kuf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="v0o4mebnt"/><path class="yvx90tbmf"/><path class="pgrmf7kuf"/><path class="yvx90tbmf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-pen-duotone" /></template>
