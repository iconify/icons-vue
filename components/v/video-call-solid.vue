<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2o5m9bjx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="d2o5m9bjx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:video-call-solid" /></template>
