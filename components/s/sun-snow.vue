<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/v/vml7w0b5c.css';
import '../../css/c/clm82nbfd.css';
import '../../css/n/nk6tfvb9f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="vml7w0b5c wm-shadow"/><path class="clm82nbfd"/><path class="nk6tfvb9f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-retro:sun-snow" /></template>
