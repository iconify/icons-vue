<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qmy4bmb0h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qmy4bmb0h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shield-minus" /></template>
