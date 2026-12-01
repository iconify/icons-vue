<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ac04-705x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ac04-705x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:dental-broken-filled" /></template>
