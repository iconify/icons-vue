<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5h_-9bos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="f5h_-9bos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-apptrust" /></template>
