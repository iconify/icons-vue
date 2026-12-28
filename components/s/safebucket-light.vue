<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rjprc2bzd.css';
import '../../css/k/k10oudb4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="rjprc2bzd"/><path class="k10oudb4u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:safebucket-light" /></template>
