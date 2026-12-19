<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qy979xb4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qy979xb4u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-xls" /></template>
