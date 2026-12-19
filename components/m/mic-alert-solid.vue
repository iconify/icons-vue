<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ityykjbgl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ityykjbgl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mic-alert-solid" /></template>
