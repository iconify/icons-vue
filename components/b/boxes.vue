<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mb97imxtj.css';
import '../../css/s/sdz_qhbyi.css';
import '../../css/g/gxujmlbui.css';
import '../../css/h/ht4mfpbjm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mb97imxtj"/><rect class="sdz_qhbyi"/><rect class="gxujmlbui"/><path class="ht4mfpbjm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:boxes" /></template>
