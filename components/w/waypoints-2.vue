<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m2st6cb-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m2st6cb-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:waypoints-2" /></template>
