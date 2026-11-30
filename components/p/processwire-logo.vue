<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z8y31_p4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z8y31_p4n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:processwire-logo" /></template>
