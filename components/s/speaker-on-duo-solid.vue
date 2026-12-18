<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eg80qenbc.css';
import '../../css/d/djecmpo_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eg80qenbc"/><path class="djecmpo_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:speaker-on-duo-solid" /></template>
