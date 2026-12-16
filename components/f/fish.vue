<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tm951f3mw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tm951f3mw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:fish" /></template>
