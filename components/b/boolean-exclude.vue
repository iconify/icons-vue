<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xz3hexd5t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xz3hexd5t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:boolean-exclude" /></template>
