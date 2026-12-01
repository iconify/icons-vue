<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gfkn-eb6t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gfkn-eb6t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-unamused-filled" /></template>
