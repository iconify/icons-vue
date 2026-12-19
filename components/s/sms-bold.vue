<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/efki_6bpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="efki_6bpi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sms-bold" /></template>
