<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r-izudbgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r-izudbgi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:data-switch" /></template>
