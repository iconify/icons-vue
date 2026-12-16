<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wdiywrbrd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wdiywrbrd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:arrow-up-right" /></template>
