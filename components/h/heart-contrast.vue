<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/veh-ltdru.css';
import '../../css/a/a4es7rbsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="veh-ltdru"/><path class="a4es7rbsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:heart-contrast" /></template>
