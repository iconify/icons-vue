<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpjm9acot.css';
import '../../css/s/spr_gcxhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpjm9acot"/><path class="spr_gcxhn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-filled-contrast" /></template>
