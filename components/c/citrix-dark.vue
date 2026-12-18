<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/on-q1cc-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="on-q1cc-x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:citrix-dark" /></template>
