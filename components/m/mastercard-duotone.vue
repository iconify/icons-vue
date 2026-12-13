<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jt162ccda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jt162ccda primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mastercard-duotone" /></template>
