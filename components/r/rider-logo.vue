<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oh79-hbvc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oh79-hbvc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rider-logo" /></template>
