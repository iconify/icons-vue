<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ztopd5ofe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ztopd5ofe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:link" /></template>
