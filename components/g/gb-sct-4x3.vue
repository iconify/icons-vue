<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oln_hsbub.css';
import '../../css/c/cz5v8xb7m.css';
import '../../css/d/dvhuwqk0u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="oln_hsbub"/><path class="cz5v8xb7m"/><path class="dvhuwqk0u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:gb-sct-4x3" /></template>
