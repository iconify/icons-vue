<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ofcmxfb7o.css';
import '../../css/x/x8f2gghbk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ofcmxfb7o"/><path clip-rule="evenodd" class="x8f2gghbk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:fire-duo-solid" /></template>
