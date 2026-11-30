<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ux26wsoia.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ux26wsoia"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:logstash-logo" /></template>
