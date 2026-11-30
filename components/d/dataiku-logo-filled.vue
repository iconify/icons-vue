<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y1atbu8or.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y1atbu8or"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dataiku-logo-filled" /></template>
