<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oxqgrt4_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oxqgrt4_a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:creative-commons-nd-filled" /></template>
