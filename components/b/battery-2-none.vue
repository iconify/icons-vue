<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/skfgplbdn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="skfgplbdn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-2-none" /></template>
