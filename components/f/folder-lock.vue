<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qezp5bcsd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qezp5bcsd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-lock" /></template>
