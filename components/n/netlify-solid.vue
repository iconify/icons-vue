<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oj8-ngbih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oj8-ngbih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:netlify-solid" /></template>
