<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nm628t75f.css';
import '../../css/k/kg6b9xb0e.css';
import '../../css/i/ivtp6weij.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nm628t75f"/><path class="kg6b9xb0e"/><path class="ivtp6weij"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:brush-2-broken" /></template>
