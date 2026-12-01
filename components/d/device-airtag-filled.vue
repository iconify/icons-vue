<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ia29cpb1u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ia29cpb1u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:device-airtag-filled" /></template>
