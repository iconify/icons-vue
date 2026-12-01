<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kp11e3edt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kp11e3edt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:playstation-triangle-filled" /></template>
