<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u97up3eeu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u97up3eeu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-arrow-down-center-corner" /></template>
