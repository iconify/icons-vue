<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pz16xacpd.css';
import '../../css/y/y9arhtm8a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pz16xacpd"/><path class="y9arhtm8a"/><path class="pz16xacpd"/><path class="y9arhtm8a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rewind-duotone" /></template>
