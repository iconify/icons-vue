<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qu97_703t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qu97_703t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:syringe" /></template>
