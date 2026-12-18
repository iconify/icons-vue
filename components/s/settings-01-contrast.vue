<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e7o30wbqp.css';
import '../../css/v/v494dkrbh.css';
import '../../css/s/s9h7b4byz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e7o30wbqp"/><path class="v494dkrbh"/><path class="s9h7b4byz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:settings-01-contrast" /></template>
