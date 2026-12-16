<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yzbtfs3un.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yzbtfs3un"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:docker-legacy" /></template>
