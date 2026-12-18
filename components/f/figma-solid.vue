<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vukjfvbdl.css';
import '../../css/v/vquihnb0p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vukjfvbdl"/><path class="vquihnb0p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:figma-solid" /></template>
