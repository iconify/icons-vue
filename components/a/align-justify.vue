<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yrk6osb5v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yrk6osb5v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:align-justify" /></template>
