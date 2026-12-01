<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mttgz0bfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mttgz0bfv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:hospital-filled" /></template>
