<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b6f1r9iwt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b6f1r9iwt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:eye" /></template>
