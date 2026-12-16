<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dqfp2qbml.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dqfp2qbml"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:laptop-record-solid" /></template>
