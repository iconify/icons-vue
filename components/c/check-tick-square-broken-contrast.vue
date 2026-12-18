<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eauapfbfe.css';
import '../../css/f/fg3rcjxvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eauapfbfe"/><path class="fg3rcjxvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-square-broken-contrast" /></template>
