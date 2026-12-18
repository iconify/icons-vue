<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_e37wixe.css';
import '../../css/u/uc_8hzgxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_e37wixe"/><path class="uc_8hzgxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-down-contrast" /></template>
