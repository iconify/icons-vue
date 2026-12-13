<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eqnpr0esm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eqnpr0esm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:brain" /></template>
