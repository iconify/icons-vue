<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f_bpw1bbu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f_bpw1bbu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pencil-ai" /></template>
