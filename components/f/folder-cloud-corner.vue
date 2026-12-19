<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ui29eccng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ui29eccng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-cloud-corner" /></template>
