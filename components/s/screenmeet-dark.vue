<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tjzqsdgnt.css';
import '../../css/q/qhh0m9swj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="tjzqsdgnt"/><path class="qhh0m9swj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:screenmeet-dark" /></template>
