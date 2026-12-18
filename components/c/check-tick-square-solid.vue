<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rxw0k9c-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="rxw0k9c-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-square-solid" /></template>
