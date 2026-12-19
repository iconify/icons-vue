<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aycv1qctv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aycv1qctv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emergency-warning" /></template>
