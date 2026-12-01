<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv362qijb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nv362qijb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-annoyed-2-filled" /></template>
