<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ci958qv5r.css';
import '../../css/i/ip3775bvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ci958qv5r"/><path class="ip3775bvk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:token-duo-solid" /></template>
