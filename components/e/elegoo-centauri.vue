<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m6ceq-m7m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m6ceq-m7m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:elegoo-centauri" /></template>
