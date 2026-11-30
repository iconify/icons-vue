<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qorh30pei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qorh30pei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:alibaba-cloud-logo-filled" /></template>
