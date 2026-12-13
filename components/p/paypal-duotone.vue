<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cchq9zagx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cchq9zagx primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:paypal-duotone" /></template>
