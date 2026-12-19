<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ibxc2vb6d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ibxc2vb6d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-arrow-left" /></template>
