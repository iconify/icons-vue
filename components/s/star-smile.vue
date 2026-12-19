<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kraoau_gl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kraoau_gl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-smile" /></template>
