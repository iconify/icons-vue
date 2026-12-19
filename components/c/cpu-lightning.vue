<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ilwc_pa7r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilwc_pa7r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cpu-lightning" /></template>
