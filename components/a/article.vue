<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cbmga0bhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cbmga0bhn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:article" /></template>
