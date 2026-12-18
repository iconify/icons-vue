<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/itgx46bso.css';
import '../../css/t/tgbpk-qjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="itgx46bso"/><path class="tgbpk-qjr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:log-in-right-contrast" /></template>
