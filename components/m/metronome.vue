<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-gms5bff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-gms5bff"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:metronome" /></template>
