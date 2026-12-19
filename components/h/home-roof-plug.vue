<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d6603gbxu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d6603gbxu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-roof-plug" /></template>
