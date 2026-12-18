<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_l9-cbhj.css';
import '../../css/l/ld3ysfwdv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o_l9-cbhj"/><path class="ld3ysfwdv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-funnel-duo-solid" /></template>
