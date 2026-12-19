<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/st1dttbey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="st1dttbey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-hide-corner" /></template>
