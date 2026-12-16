<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sr2j5hbss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sr2j5hbss"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:code-playhead-solid" /></template>
