<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pd9i4_c-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pd9i4_c-z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-share" /></template>
