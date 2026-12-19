<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g2ftu9b2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g2ftu9b2w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-doc" /></template>
