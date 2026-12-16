<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s4wfklk2e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s4wfklk2e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:soundcloud" /></template>
