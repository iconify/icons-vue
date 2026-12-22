<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z1j3od-mj.css';
import '../../css/v/vswu71b9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z1j3od-mj"/><path class="vswu71b9t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:calendar-arrow-up-filled" /></template>
