<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y6-5yog4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y6-5yog4n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:hard-drive-check-solid" /></template>
