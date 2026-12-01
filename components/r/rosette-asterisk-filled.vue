<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/asu4rwbnn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="asu4rwbnn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-asterisk-filled" /></template>
