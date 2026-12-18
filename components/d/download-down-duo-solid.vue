<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oqwyklzwa.css';
import '../../css/b/b8zwt9lly.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oqwyklzwa"/><path class="b8zwt9lly"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-down-duo-solid" /></template>
