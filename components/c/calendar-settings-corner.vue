<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xm01b_bvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xm01b_bvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-settings-corner" /></template>
