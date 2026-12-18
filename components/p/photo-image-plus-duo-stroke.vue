<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hu7nugbad.css';
import '../../css/n/nhkuhvizk.css';
import '../../css/k/kuqojuhvb.css';
import '../../css/k/k-auuuq0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hu7nugbad"/><path class="nhkuhvizk"/><path clip-rule="evenodd" class="kuqojuhvb"/><path clip-rule="evenodd" class="k-auuuq0o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:photo-image-plus-duo-stroke" /></template>
