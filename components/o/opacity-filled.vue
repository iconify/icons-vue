<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f8-w3ebgj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f8-w3ebgj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:opacity-filled" /></template>
