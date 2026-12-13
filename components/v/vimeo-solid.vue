<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/drl4kwfex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="drl4kwfex"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:vimeo-solid" /></template>
