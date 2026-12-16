<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gu6rzb20j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gu6rzb20j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:comment" /></template>
