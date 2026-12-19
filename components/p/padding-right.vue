<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eg6jen-fc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eg6jen-fc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:padding-right" /></template>
