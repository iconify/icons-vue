<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p0i69criu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="p0i69criu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:yadisk" /></template>
