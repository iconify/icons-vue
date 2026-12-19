<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iz677hb9y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iz677hb9y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-clock-corner" /></template>
