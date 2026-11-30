<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lctmss1sy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lctmss1sy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:statamic-logo-filled" /></template>
