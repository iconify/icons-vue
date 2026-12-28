<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vcp4bsw2a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vcp4bsw2a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:keyboard-escape" /></template>
