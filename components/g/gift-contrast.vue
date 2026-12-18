<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y0a497b-u.css';
import '../../css/x/xi1ru2bva.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y0a497b-u"/><path class="xi1ru2bva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:gift-contrast" /></template>
