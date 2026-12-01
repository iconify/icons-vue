<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bgvbuibpb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bgvbuibpb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:camera-rotate-filled" /></template>
