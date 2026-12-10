<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cqnw6pb8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cqnw6pb8i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:sonoff-logo" /></template>
