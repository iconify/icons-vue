<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmwj4hbvd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmwj4hbvd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:file-arrow-left-filled" /></template>
