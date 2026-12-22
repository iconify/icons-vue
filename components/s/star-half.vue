<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sufkdl7ep.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sufkdl7ep"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:star-half" /></template>
