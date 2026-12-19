<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vswzjcceu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vswzjcceu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-dashed" /></template>
