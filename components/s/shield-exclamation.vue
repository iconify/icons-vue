<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/opeu9ilcz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="opeu9ilcz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shield-exclamation" /></template>
